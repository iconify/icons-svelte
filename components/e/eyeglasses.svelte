<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/il89s1bxd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="il89s1bxd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:eyeglasses" {...props}></Icon>
