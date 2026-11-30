<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zprh3pboi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zprh3pboi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:activity" {...props}></Icon>
