<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p_55i2g9q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p_55i2g9q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:collapse" {...props}></Icon>
