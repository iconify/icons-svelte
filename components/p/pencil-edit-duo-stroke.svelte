<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u6dzn1b0r.css';
import '../../css/r/rqtwa1bzy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u6dzn1b0r"/><path class="rqtwa1bzy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pencil-edit-duo-stroke" {...props}></Icon>
