<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wzu0vetaj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wzu0vetaj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:ladybug-gloss" {...props}></Icon>
