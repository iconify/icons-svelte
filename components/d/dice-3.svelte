<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sbkgglb2t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sbkgglb2t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:dice-3" {...props}></Icon>
