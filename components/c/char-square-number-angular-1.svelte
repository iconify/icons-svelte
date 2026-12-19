<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o4q8dab6u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o4q8dab6u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-number-angular-1" {...props}></Icon>
