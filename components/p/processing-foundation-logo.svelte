<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zpqfivb6l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zpqfivb6l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:processing-foundation-logo" {...props}></Icon>
