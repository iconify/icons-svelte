<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xae4axbfh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xae4axbfh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:chess-rook" {...props}></Icon>
