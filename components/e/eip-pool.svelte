<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m92t4mb_p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m92t4mb_p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:eip-pool" {...props}></Icon>
