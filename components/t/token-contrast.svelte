<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y7x6i3bbq.css';
import '../../css/c/cygnk2yir.css';
import '../../css/i/iubxm5btv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y7x6i3bbq"/><path class="cygnk2yir"/><path class="iubxm5btv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:token-contrast" {...props}></Icon>
