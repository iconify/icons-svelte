<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b7auaob-z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b7auaob-z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:dice-1" {...props}></Icon>
