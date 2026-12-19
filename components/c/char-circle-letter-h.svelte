<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bg83niaed.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bg83niaed"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-letter-h" {...props}></Icon>
