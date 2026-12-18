<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bobfxtmja.css';
import '../../css/o/ohrkblbnh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bobfxtmja"/><path clip-rule="evenodd" class="ohrkblbnh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:eye-on-duo-solid" {...props}></Icon>
