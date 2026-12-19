<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jkb6r_bie.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jkb6r_bie"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:woman" {...props}></Icon>
