<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gm-7qsu4k.css';
import '../../css/p/p4_f3bc_y.css';
import '../../css/y/y-tzrjbxj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gm-7qsu4k"/><path class="p4_f3bc_y"/><path class="y-tzrjbxj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:club-filled" {...props}></Icon>
