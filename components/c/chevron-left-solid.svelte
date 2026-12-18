<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zrezdwbgi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zrezdwbgi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-left-solid" {...props}></Icon>
