<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/szcbegb9d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="szcbegb9d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:coze-logo" {...props}></Icon>
