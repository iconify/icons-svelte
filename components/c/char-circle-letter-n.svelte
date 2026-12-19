<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b4kfbnbxg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b4kfbnbxg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-letter-n" {...props}></Icon>
