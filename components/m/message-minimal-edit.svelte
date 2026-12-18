<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/d/ddybnvz5q.css';
import '../../css/k/k7eiyqlto.css';
import '../../css/g/g4xhydbgt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="ddybnvz5q"/><path class="k7eiyqlto"/><path class="g4xhydbgt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:message-minimal-edit" {...props}></Icon>
