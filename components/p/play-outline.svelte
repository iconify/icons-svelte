<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dqa9-ibqk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dqa9-ibqk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:play-outline" {...props}></Icon>
