<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ki5229_eh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ki5229_eh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ktor-logo-filled" {...props}></Icon>
