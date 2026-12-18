<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z2em80bfo.css';
import '../../css/e/eh4s29bzv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z2em80bfo"/><path class="eh4s29bzv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:server-contrast" {...props}></Icon>
