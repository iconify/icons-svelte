<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t840tqbwu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t840tqbwu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:corner-fat-up-left" {...props}></Icon>
