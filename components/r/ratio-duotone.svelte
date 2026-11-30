<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uwb5upuqq.css';
import '../../css/z/z2cu1n7fz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="uwb5upuqq"/><path class="z2cu1n7fz"/><path class="uwb5upuqq"/><path class="z2cu1n7fz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ratio-duotone" {...props}></Icon>
