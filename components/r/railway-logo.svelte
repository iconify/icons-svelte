<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/awxvx0qlx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="awxvx0qlx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:railway-logo" {...props}></Icon>
