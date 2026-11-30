<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/k3_tzugmu.css';
import '../../css/u/uqwnyhbyu.css';
import '../../css/n/nowrnsble.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="k3_tzugmu"/><path class="uqwnyhbyu"/><path class="nowrnsble"/><path class="uqwnyhbyu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:user-round-shield-duotone" {...props}></Icon>
