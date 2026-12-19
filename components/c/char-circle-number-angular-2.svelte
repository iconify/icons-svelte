<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u5t8ehbbp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u5t8ehbbp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-number-angular-2" {...props}></Icon>
