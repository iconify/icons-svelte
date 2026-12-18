<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oy3iymb7t.css';
import '../../css/o/ogaorabxp.css';
import '../../css/k/km0vy2g4z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oy3iymb7t"/><path class="ogaorabxp"/><path class="km0vy2g4z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:play-circle-contrast" {...props}></Icon>
