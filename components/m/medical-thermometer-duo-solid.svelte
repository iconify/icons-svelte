<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u6yu1gbby.css';
import '../../css/r/r24s71b5t.css';
import '../../css/r/r7bi4zbei.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u6yu1gbby"/><path class="r24s71b5t"/><path class="r7bi4zbei"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:medical-thermometer-duo-solid" {...props}></Icon>
