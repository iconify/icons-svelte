<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mr62ibcbd.css';
import '../../css/v/vqo-pnx5v.css';
import '../../css/t/t_69hpuni.css';
import '../../css/b/boz1ay-3b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mr62ibcbd"/><path class="vqo-pnx5v"/><path class="t_69hpuni"/><path class="boz1ay-3b"/><path class="vqo-pnx5v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:file-pen-duotone" {...props}></Icon>
