<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xmeszgbmi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xmeszgbmi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:person-sitting" {...props}></Icon>
