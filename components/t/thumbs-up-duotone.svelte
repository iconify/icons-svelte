<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fvx4e4bpf.css';
import '../../css/w/wscznachz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fvx4e4bpf"/><path class="fvx4e4bpf"/><path class="wscznachz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:thumbs-up-duotone" {...props}></Icon>
