<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tuthlyb_t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tuthlyb_t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:trending-up-down-gloss" {...props}></Icon>
