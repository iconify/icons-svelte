<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/x64w0obso.css';
import '../../css/l/lnr7lqbcg.css';
import '../../css/s/stdfjj3wr.css';
import '../../css/n/n4drtnbcu.css';
import '../../css/n/n50_7sbat.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="x64w0obso"/><path class="lnr7lqbcg"/><path class="stdfjj3wr"/><path class="n4drtnbcu"/><path class="n50_7sbat"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:align-objects-center" {...props}></Icon>
