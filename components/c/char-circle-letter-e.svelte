<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dfuzjhbfu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dfuzjhbfu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-letter-e" {...props}></Icon>
