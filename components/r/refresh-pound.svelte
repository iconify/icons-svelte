<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ivc-a5bbn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ivc-a5bbn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:refresh-pound" {...props}></Icon>
