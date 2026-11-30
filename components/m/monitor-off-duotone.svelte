<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/da7qwgblb.css';
import '../../css/f/ffs26fbkv.css';
import '../../css/a/a6gllsb5h.css';
import '../../css/s/sxs-rfblv.css';
import '../../css/g/gl3o38_gx.css';
import '../../css/j/j2xhv4b7i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="da7qwgblb"/><path class="ffs26fbkv"/><path class="a6gllsb5h"/><path class="sxs-rfblv"/><path class="gl3o38_gx"/><path class="j2xhv4b7i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:monitor-off-duotone" {...props}></Icon>
