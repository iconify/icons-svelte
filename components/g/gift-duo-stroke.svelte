<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rdbu4vbbq.css';
import '../../css/g/ge-2pc_zv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rdbu4vbbq"/><path class="ge-2pc_zv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:gift-duo-stroke" {...props}></Icon>
