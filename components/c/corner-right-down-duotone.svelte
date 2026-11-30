<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/ph9_0abqt.css';
import '../../css/o/o0nsrbcea.css';
import '../../css/p/pwdyapbac.css';
import '../../css/q/qmncala0e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ph9_0abqt"/><path class="o0nsrbcea"/><path class="pwdyapbac"/><path class="qmncala0e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:corner-right-down-duotone" {...props}></Icon>
