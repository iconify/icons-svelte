<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s6qky21_y.css';
import '../../css/y/y4qw0vo7s.css';
import '../../css/u/ues6pirar.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s6qky21_y"/><path class="y4qw0vo7s"/><path class="ues6pirar"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:git-branch-duo-solid" {...props}></Icon>
