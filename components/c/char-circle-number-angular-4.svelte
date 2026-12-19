<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v5s66dtgc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v5s66dtgc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-number-angular-4" {...props}></Icon>
