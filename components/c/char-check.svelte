<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z6b70_i9u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z6b70_i9u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-check" {...props}></Icon>
