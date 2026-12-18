<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fpwrfcz-k.css';
import '../../css/s/sajopdbbd.css';
import '../../css/c/c5iyckfjd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fpwrfcz-k"/><path class="sajopdbbd"/><path class="c5iyckfjd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:x-com-duo-solid" {...props}></Icon>
