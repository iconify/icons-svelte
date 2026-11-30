<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qgfkbzb5p.css';
import '../../css/r/rsak3cfbe.css';
import '../../css/g/gwnzmxb1a.css';
import '../../css/c/c4pmn2eue.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qgfkbzb5p"/><path class="rsak3cfbe"/><path class="gwnzmxb1a"/><path class="c4pmn2eue"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:iteration-ccw-duotone" {...props}></Icon>
