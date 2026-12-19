<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/ginhu6yeq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ginhu6yeq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:gear-7" {...props}></Icon>
