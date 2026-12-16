<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ljroufbzy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ljroufbzy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:arrow-up-down" {...props}></Icon>
