<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oqwyklzwa.css';
import '../../css/h/h0ay_kr-z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oqwyklzwa"/><path class="h0ay_kr-z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:upload-up-duo-solid" {...props}></Icon>
