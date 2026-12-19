<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hy6u8yszg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hy6u8yszg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:git-branch-minus" {...props}></Icon>
