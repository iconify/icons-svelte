<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bmr0jabvx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bmr0jabvx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:dot-pattern-effect" {...props}></Icon>
