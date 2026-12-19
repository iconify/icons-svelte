<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/abk9z7bsx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="abk9z7bsx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-letter-w" {...props}></Icon>
