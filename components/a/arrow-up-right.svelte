<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z09f75y0b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z09f75y0b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:arrow-up-right" {...props}></Icon>
