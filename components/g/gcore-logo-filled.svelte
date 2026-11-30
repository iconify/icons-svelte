<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pw92veb8w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pw92veb8w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gcore-logo-filled" {...props}></Icon>
