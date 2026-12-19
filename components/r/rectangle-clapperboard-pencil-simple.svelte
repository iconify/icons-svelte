<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lu_yn-l9v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lu_yn-l9v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-clapperboard-pencil-simple" {...props}></Icon>
