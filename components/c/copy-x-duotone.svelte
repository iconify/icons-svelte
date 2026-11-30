<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pn1hbltyw.css';
import '../../css/q/qagc1qa8v.css';
import '../../css/z/zvnztgbki.css';
import '../../css/y/ytnc43byx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pn1hbltyw"/><path class="qagc1qa8v"/><path class="pn1hbltyw"/><path class="zvnztgbki"/><path class="ytnc43byx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:copy-x-duotone" {...props}></Icon>
