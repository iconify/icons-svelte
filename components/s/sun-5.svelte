<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ek0iome9j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ek0iome9j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sun-5" {...props}></Icon>
