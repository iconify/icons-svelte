<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u8oxp2bqg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u8oxp2bqg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:celery-logo-filled" {...props}></Icon>
