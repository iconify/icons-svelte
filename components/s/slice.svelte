<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tza0tgb7x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tza0tgb7x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:slice" {...props}></Icon>
