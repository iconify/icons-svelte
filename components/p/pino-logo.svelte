<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/leip0abca.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="leip0abca"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pino-logo" {...props}></Icon>
