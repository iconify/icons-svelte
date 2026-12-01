<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/heejfjbcd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="heejfjbcd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:package-filled" {...props}></Icon>
