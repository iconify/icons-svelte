<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jgjjmz5ww.css';
import '../../css/l/ldhy71dwv.css';
import '../../css/b/bhgkydq8l.css';
import '../../css/p/pmuiqo95v.css';
import '../../css/f/fjh4efbca.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jgjjmz5ww"/><path class="ldhy71dwv"/><path class="bhgkydq8l"/><path class="pmuiqo95v"/><path class="fjh4efbca"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bed-duotone" {...props}></Icon>
