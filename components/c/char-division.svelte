<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fp0hj_tpe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fp0hj_tpe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-division" {...props}></Icon>
