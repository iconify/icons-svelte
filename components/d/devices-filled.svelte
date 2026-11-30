<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kemvitb1b.css';
import '../../css/t/tyuzrib3h.css';
import '../../css/a/abrwvfexl.css';
import '../../css/e/ee0m3bcxk.css';
import '../../css/f/f9pgnz4nr.css';
import '../../css/p/pgptb0bwu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kemvitb1b"/><path class="tyuzrib3h"/><path class="abrwvfexl"/><path class="ee0m3bcxk"/><path class="f9pgnz4nr"/><path class="pgptb0bwu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:devices-filled" {...props}></Icon>
