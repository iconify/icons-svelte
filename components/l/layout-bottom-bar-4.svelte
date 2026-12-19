<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oai-87bsw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oai-87bsw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-bottom-bar-4" {...props}></Icon>
