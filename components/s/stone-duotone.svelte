<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/cfgyg9btk.css';
import '../../css/i/iosix3mwt.css';
import '../../css/b/bzh4j8b7w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="cfgyg9btk"/><path class="cfgyg9btk"/><path class="iosix3mwt"/><path class="bzh4j8b7w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:stone-duotone" {...props}></Icon>
