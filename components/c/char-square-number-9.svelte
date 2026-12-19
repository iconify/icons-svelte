<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/il6xqfqki.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="il6xqfqki"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-number-9" {...props}></Icon>
