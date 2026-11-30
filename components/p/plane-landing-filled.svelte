<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/ncq12ku1v.css';
import '../../css/v/vr0uqccao.css';
import '../../css/e/eisa2cb9u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ncq12ku1v"/><path class="vr0uqccao"/><path class="eisa2cb9u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:plane-landing-filled" {...props}></Icon>
