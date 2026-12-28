<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qpf4dy7jy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qpf4dy7jy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:align-start-horizontal" {...props}></Icon>
