<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t5bk54xuz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t5bk54xuz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:list-checks" {...props}></Icon>
