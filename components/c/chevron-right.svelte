<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zja_6bc6y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zja_6bc6y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chevron-right" {...props}></Icon>
