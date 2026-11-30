<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/shauc7bcc.css';
import '../../css/t/thewtbbsb.css';
import '../../css/w/w6w64fb2i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="shauc7bcc"/><path class="thewtbbsb"/><path class="shauc7bcc"/><path class="w6w64fb2i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:houses-duotone" {...props}></Icon>
