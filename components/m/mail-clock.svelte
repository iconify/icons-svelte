<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bopw6rbqw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bopw6rbqw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mail-clock" {...props}></Icon>
