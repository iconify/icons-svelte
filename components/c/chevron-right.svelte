<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zlq4w4nlz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zlq4w4nlz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chevron-right" {...props}></Icon>
