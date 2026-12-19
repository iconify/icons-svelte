<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/axbaw0b9t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="axbaw0b9t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-letter-z" {...props}></Icon>
