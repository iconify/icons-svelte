<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/quk7shb_e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="quk7shb_e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:number-100-dots" {...props}></Icon>
