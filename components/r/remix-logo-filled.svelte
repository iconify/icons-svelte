<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iwukh9b7t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iwukh9b7t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:remix-logo-filled" {...props}></Icon>
