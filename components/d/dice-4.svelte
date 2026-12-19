<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/si8gvtbda.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="si8gvtbda"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:dice-4" {...props}></Icon>
