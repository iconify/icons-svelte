<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n_cyjh5hd.css';
import '../../css/a/a7c_2obdl.css';
import '../../css/c/ckeekcbdk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="n_cyjh5hd"><path class="a7c_2obdl"/><path class="ckeekcbdk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bootstrap" {...props}></Icon>
