<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kf39n9c8o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kf39n9c8o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:layout-plus" {...props}></Icon>
