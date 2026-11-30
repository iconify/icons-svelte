<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n1xnc4fyw.css';
import '../../css/y/y2j-dk5mb.css';
import '../../css/s/so4_w3bvs.css';
import '../../css/h/hclo6jb2r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n1xnc4fyw"/><path class="y2j-dk5mb"/><path class="so4_w3bvs"/><path class="hclo6jb2r"/><path class="n1xnc4fyw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:annoyed-duotone" {...props}></Icon>
