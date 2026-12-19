<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oj-6zdbpp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oj-6zdbpp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-euro" {...props}></Icon>
