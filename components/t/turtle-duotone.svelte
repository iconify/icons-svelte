<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gpf3r5bdj.css';
import '../../css/u/uk0xtk7wl.css';
import '../../css/n/nr2r_1b7m.css';
import '../../css/m/me4ih5egx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gpf3r5bdj"/><path class="gpf3r5bdj"/><path class="uk0xtk7wl"/><path class="nr2r_1b7m"/><path class="me4ih5egx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:turtle-duotone" {...props}></Icon>
