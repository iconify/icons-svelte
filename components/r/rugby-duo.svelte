<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/ra3v-3bip.css';
import '../../css/o/o64ibpbki.css';
import '../../css/e/ekb3pxpsx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ra3v-3bip"/><path class="o64ibpbki wm-a"/><path class="ekb3pxpsx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:rugby-duo" {...props}></Icon>
