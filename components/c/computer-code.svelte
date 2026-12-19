<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/utjl2s5os.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="utjl2s5os"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:computer-code" {...props}></Icon>
