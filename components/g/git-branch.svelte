<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kz4x5pbec.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kz4x5pbec"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:git-branch" {...props}></Icon>
