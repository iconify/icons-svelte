<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nz33jp-qo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nz33jp-qo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:padding-top" {...props}></Icon>
