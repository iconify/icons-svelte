<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kqog17b2u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kqog17b2u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:square-key-filled" {...props}></Icon>
