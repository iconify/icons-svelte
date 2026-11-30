<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yewhg_54b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yewhg_54b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shell" {...props}></Icon>
