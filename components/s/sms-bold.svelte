<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/efki_6bpi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="efki_6bpi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sms-bold" {...props}></Icon>
