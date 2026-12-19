<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yhpk5gblw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yhpk5gblw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:ship" {...props}></Icon>
