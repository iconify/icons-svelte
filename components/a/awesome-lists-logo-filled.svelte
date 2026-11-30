<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bc3euxb-y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bc3euxb-y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:awesome-lists-logo-filled" {...props}></Icon>
