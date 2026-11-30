<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tprj1eb7b.css';
import '../../css/f/fo-4-ob9q.css';
import '../../css/u/u-gg4zble.css';
import '../../css/q/q02n-l0zl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tprj1eb7b"/><path class="fo-4-ob9q"/><path class="u-gg4zble"/><path class="q02n-l0zl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:check-double-duotone" {...props}></Icon>
