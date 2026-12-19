<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fgp9ndbit.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fgp9ndbit"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cancel-s" {...props}></Icon>
