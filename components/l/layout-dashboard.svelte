<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j98n2edwk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j98n2edwk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-dashboard" {...props}></Icon>
