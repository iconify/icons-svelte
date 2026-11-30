<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uhjfhlbho.css';
import '../../css/n/nyeqy1xus.css';
import '../../css/r/rv17trgti.css';
import '../../css/o/o2dydi33t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="uhjfhlbho"/><path class="nyeqy1xus"/><path class="rv17trgti"/><path class="o2dydi33t"/><path class="nyeqy1xus"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:user-check-duotone" {...props}></Icon>
