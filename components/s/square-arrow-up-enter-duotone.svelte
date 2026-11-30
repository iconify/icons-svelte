<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/so7639bqv.css';
import '../../css/u/ul3vdqbel.css';
import '../../css/u/u7kde4urw.css';
import '../../css/m/mx4vdbcoq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="so7639bqv"/><path class="ul3vdqbel"/><path class="u7kde4urw"/><path class="mx4vdbcoq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-arrow-up-enter-duotone" {...props}></Icon>
