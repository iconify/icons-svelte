<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n92wrnt-x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n92wrnt-x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-number-angular-8" {...props}></Icon>
