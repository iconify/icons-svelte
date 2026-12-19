<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kp3tw0bhx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kp3tw0bhx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:delete-trash-close" {...props}></Icon>
