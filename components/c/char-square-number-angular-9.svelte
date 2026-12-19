<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j3neqbyep.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j3neqbyep"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-number-angular-9" {...props}></Icon>
