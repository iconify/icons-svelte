<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oehtwccus.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oehtwccus"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sun-4" {...props}></Icon>
