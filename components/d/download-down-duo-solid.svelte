<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oqwyklzwa.css';
import '../../css/b/b8zwt9lly.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oqwyklzwa"/><path class="b8zwt9lly"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:download-down-duo-solid" {...props}></Icon>
