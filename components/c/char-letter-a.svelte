<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u1dq-cbuy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u1dq-cbuy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-letter-a" {...props}></Icon>
