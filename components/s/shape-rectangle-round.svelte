<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iowcmfpmz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iowcmfpmz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-rectangle-round" {...props}></Icon>
