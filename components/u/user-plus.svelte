<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bc4kpiphp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bc4kpiphp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:user-plus" {...props}></Icon>
