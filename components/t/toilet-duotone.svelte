<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/obf1k9njj.css';
import '../../css/p/ppd-ypb8q.css';
import '../../css/o/odnjp3bok.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="obf1k9njj"/><path class="ppd-ypb8q"/><path class="odnjp3bok"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:toilet-duotone" {...props}></Icon>
